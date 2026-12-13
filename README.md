<h1 align="center">Thinking Particles - Procedural Particle Simulation Plugin for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-23a5d5?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Thinking Particles - particle system plugin, procedural motion, 3ds Max VFX, motion graphics</i></p>

<p align="center"><img src="./assets/cover.png" alt="Thinking Particles on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 Download and Install</h2>

<p align="center">
  <a href="https://kofi-studio2003.github.io/thinking-particles/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Thinking Particles

Thinking Particles is a particle system plugin for Autodesk 3ds Max, developed by Cebas Computer GmbH. It drives procedural motion for VFX and motion graphics shots through node-based rule sets rather than keyframed emitter animation.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Quad-core 2.5 GHz | 8-core 3.5 GHz or higher |
| RAM | 16 GB | 32 GB or more |
| GPU | DirectX 11 compatible | Dedicated GPU with 4 GB VRAM |
| Storage | 2 GB free for plugin files | SSD with 10 GB free for caches |
| Host application | 3ds Max 2020 | 3ds Max 2023 or newer |

## Recipes

### Recipe 1: Emit particles from a mesh surface

Build a basic surface emitter that releases particles across a selected object.

1. Select your mesh and open the Thinking Particles menu, then choose Create Particle System.
2. In the Dynamic Set dialog, add a Birth operator and wire the mesh as its source.
3. Set Birth rate and lifetime in the operator parameters, then scrub the timeline to preview.
4. Add a Position operator and connect it after Birth to anchor emission to the surface.

**Gotcha:** Birth rate counts particles per frame, so a high rate on a long timeline can flood memory before the cache is written.

### Recipe 2: Drive motion with a procedural rule

Make particles follow a force field instead of hand-keyed paths.

1. Add a Force operator from the operator list and set its type to Wind or Vortex.
2. Wire Force after Position in the flow so it acts on spawned particles.
3. Tune strength and falloff values, then play the timeline to observe drift.
4. Stack a Damping operator after Force to keep velocities from growing without limit.

**Gotcha:** Operator order matters; placing Force before Birth means no particle exists to receive the force.

### Recipe 3: Save a simulation to a particle cache

Bake the simulation so playback is deterministic on render day.

1. Open the Caching panel in the Thinking Particles rollout.
2. Set the frame range to match your scene and choose a cache folder on a fast drive.
3. Click Bake and wait for the progress bar to finish.
4. Replay the timeline to confirm the cached frames match the live simulation.

**Gotcha:** Changing any operator parameter after baking invalidates the cache silently until you rebake.

### Recipe 4: Render particles as instanced geometry

Replace point sprites with real meshes for close-up shots.
​
1. Create or pick a low-poly mesh to use as the instance source.
2. Add a Shape operator and set its mode to Instance, then load the mesh.
3. Connect the Shape operator downstream of Position so each particle gets a transform.
4. Adjust scale variation and orientation settings, then test-render a single frame.

**Gotcha:** High instance counts plus heavy source meshes will stall the viewport; keep the source mesh under a few hundred polygons.
​
### Recipe 5: Split particles into groups by condition

Route particles into separate streams based on age, speed, or a test.

1. Add a Filter operator and open its condition editor.
2. Define a test such as age greater than a value or speed above a threshold.
3. Create two output branches, one for passing particles and one for the rest.
4. Wire distinct operators into each branch, for example a color override on one path.

**Gotcha:** Every particle must reach a terminal operator in each branch, or passing particles vanish without a warning.

### Recipe 6: Export particles to a file sequence

Send baked particle data to disk for compositing or external tools.
​
1. Complete a bake first so the simulation is stable across frames.
2. Open the Export panel and select a format such as CSV or PRT.
3. Choose the frame range and output directory, then start the export.
4. Load the sequence into your compositor to verify point counts match the bake.

**Gotcha:** Exporting before baking captures live floating-point drift, so positions can shift slightly between runs.

## FAQ

### How do operator connections differ from standard 3ds Max particle flows?

Thinking Particles uses a node graph where operators chain in explicit order, so data passes only along wired connections. Unwired operators do nothing, which is the most common cause of a simulation that previews as empty.

### Can I mix Thinking Particles with native 3ds Max particle systems in one scene?

Yes. Thinking Particles runs alongside native systems and standard scene objects. Forces and collision objects can be shared, but each system manages its own cache and timeline evaluation independently.

### Where does Thinking Particles store baked cache files?

Cache files go to the folder set in the Caching panel, defaulting to a subfolder of the scene directory. Point the path to a fast local drive, since network paths slow baking and can corrupt frames on interruption.

### Does the plugin support distributed or network rendering?

Simulations bake on the workstation and render from the cache, so render nodes need the cache files and the plugin installed. Confirm every node reads the same cache path before submitting a job.

## Notes

Thinking Particles is a commercial plugin by Cebas Computer GmbH. 3ds Max and Windows are trademarks of Autodesk and Microsoft respectively. Feature names and dialog labels may differ between plugin and host versions; consult the vendor documentation for the release you run.

<!-- m:b40384eb55 -->

