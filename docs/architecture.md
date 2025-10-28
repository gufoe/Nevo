# Simulation architecture

This overview describes the handful of moving parts that keep the demo running.  The aim is to show *who talks to whom* rather than restating implementation details.

## Runtime surfaces

The browser entry point (`init.js`) wires together rendering, the simulation loop, and global configuration objects.  Its job is to:

- create the canvas/rendering context and configure frame rates;
- own the top-level `Conf` object that stores tunable constants for the world, meals, and Nevos;
- run an `update` loop that advances the world state `fastFps` times per tick when fast-forwarding and at least once per animation frame otherwise; and
- call `world.update()` and `world.draw()` while keeping helper overlays (graphs, HUD, camera zoom) in sync.

`world/world.js` encapsulates almost all mutable game state.  The world instance owns collections of agents (`nevos`), food (`meals`), and history records while exposing high-level operations such as `spawnMeal`, `setMeals`, `update`, and `draw`.  Rendering functions reach into the world to read entity state, but all lifecycle decisions (birth, death, reproduction, respawn timers) originate from world methods so that the update loop stays in one place.

The world delegates behavior to domain-specific types:

- `world/nevo.js` defines a Nevo creature and exposes `update` and `draw` hooks.  The world calls `nevo.update()` with a callback that iterates through nearby lattice cells so each Nevo can perceive its surroundings before deciding on movement.
- `world/meal.js` represents energy sources.  The world handles placement and respawn timing, while each meal tracks its own age and derived color to express freshness.
- `evolution/generation.js` coordinates genetic reproduction.  When a generation ends, the world passes its Nevos through the `Generation` helpers to sort by fitness and spawn the next population.

Spatial queries are accelerated through a loose grid (`this.lattice`).  Any object with a `pos` vector is registered via `world.latticize(obj)`.  During updates, Nevos are asked to evaluate all objects in the current cell and its eight neighbors.  This keeps the simulation scalable without requiring global searches each frame.

Utility modules inside `utils/` stay stateless.  They provide math helpers (`vec.js`, `angle.js`), random distributions (`distr.js`), buffered sequences (`seq.js`), and rendering utilities.  Because they are pure helpers, the world and Nevo code can depend on them freely without worrying about additional lifecycle coordination.

## Life of a frame

1. **Input / timing.** `init.js` decides how many simulation steps to run this tick (fast-forward vs. realtime) and forwards configuration values.
2. **World update.** The World clears expired timeouts, advances meal timers, and then walks each Nevo with a neighbor-iteration callback so creatures can sense nearby meals and peers.
3. **Creature thinking.** Each Nevo feeds its sensory snapshot into its `Net`.  The network runs a tick, producing thrust and rotation commands.
4. **Consequences.** The Nevo applies movement, requests meal removals, and updates health.  The World records deaths, respawns food, and updates history counters.
5. **Rendering.** `world.draw()` produces the scene.  HUD overlays read from `history` to display graphs while staying read-only with respect to the core state.

This cycle keeps responsibilities local: only the World mutates shared collections, only Nevos interpret neural outputs, and only `init.js` handles scheduling.

Put differently: the simulation loop talks to the `World`, the `World` curates collections of domain objects, and those objects encapsulate their own sensing/acting logic.  Keeping those responsibilities clear makes it easier to experiment with new behaviors or visualizations without threading state across unrelated files.
