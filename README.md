# Gargantua

A detailed prompt for creating a cinematic, interactive black hole simulation in a single, self-contained HTML file.

Inspired by Gargantua in *Interstellar*, this project defines a visual and technical brief for rendering a rotating supermassive black hole in the browser. It focuses on gravitational lensing, turbulent accretion flow, relativistic light effects, and a restrained deep-space environment.

The prompt specifies the experience and its acceptance criteria while leaving the rendering architecture open. Research, implementation, visual inspection, and refinement are part of the task.

## Visual Direction

The scene should communicate the scale and optical behavior of a black hole through light and motion. The accretion disk, its gravitationally bent images, and the distorted background should remain coherent as the observer changes position.

The central requirements are:

- **Gravitational lensing:** curved light paths that affect both the accretion disk and the surrounding star field, including secondary images and compressed structure near critical trajectories.
- **Accretion flow:** a disk with depth, differential rotation, turbulent filaments, local temperature variation, and detail across multiple spatial scales.
- **Relativistic appearance:** plausible brightness asymmetry, Doppler shifting, gravitational redshift, and effects associated with rapid rotation.
- **Black hole shadow:** an apparent dark region shaped by light capture and lensing, with luminous structures arising from surrounding emission.
- **Deep-space environment:** a stable stellar background with varied brightness and color, faint galactic structure, and substantial negative space.
- **Cinematic rendering:** controlled exposure, deep blacks, preserved highlight detail, restrained bloom, and stable fine structure in motion.

The opening view should be carefully composed. The scene should also hold up at higher inclinations, near the disk plane, and across a useful range of viewing distances.

## Delivery Requirements

The requested implementation must be one complete HTML file that opens directly in a modern desktop browser.

- All code and required assets contained in the file.
- No installation, build process, local server, or separately downloaded resources.
- Full-viewport rendering with responsive resizing and sensible high-DPI handling.
- Smooth mouse interaction for orbiting and changing distance.
- Camera constraints that preserve usable views during normal interaction.
- No visible text, labels, controls, branding, or overlays.
- No introductory sequence or audio by default.

Direct local operation is a core requirement. Rendering choices must remain compatible with opening the file through `file://`.

## Technical Approach

The prompt requires research into relevant physics, rendering methods, and browser capabilities before implementation. It does not prescribe a graphics library, shader structure, or numerical method.

Scientifically informed approximations are acceptable where exact calculations would prevent interactive rendering. Those approximations should preserve geometry-dependent lensing, continuity during camera movement, and the qualitative behavior of the underlying phenomena.

Performance work should protect the most visually important regions. Adaptive sampling, procedural detail, precomputation, and resolution management are possible approaches; their value depends on the image quality and stability they deliver.

## Using the Prompt

Use the full master prompt as the implementation brief. It asks for a finished HTML artifact, including research and internal iteration, rather than a tutorial or an architecture proposal.

Evaluate the resulting implementation by opening it locally, moving the camera through different orientations and distances, and resizing the browser. Pay particular attention to disk wrapping, background lensing, highlight detail, temporal stability, and interaction latency.

The requirements describe the intended result. They do not establish numerical accuracy or guarantee a particular frame rate across hardware and browsers.
