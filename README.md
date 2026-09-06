## Gargantua Prompt

# Gargantua

A single-file, real-time visualization of a rapidly rotating supermassive black hole. Light paths are integrated through curved spacetime on the GPU, so the black-hole shadow, the photon ring, the wrapped accretion disk and the distorted star field all emerge from the same optical model rather than from screen-space effects.

The entire renderer — HTML, CSS, shaders and procedural assets — is contained in one file with no build step, no package manager and no runtime downloads. Save it and open it directly in a browser.

## Rendering approach

- Per-pixel ray marching through a Kerr-like geodesic approximation, evaluated entirely in the fragment shader.
- Volumetric accretion disk with finite scale height, radial density and temperature gradients, and differential rotation.
- Multi-octave procedural turbulence advected along the orbital flow field, so filamentary structure shears with the plasma instead of sliding across it.
- Emission derived from a temperature-based color ramp, modulated by relativistic Doppler boosting and gravitational redshift.
- Procedural star field and faint background structure sampled through the same bent rays, producing lensed and multiply-imaged background sources.
- HDR accumulation, physically motivated bloom restricted to genuinely intense emission, and filmic tone mapping.
- Temporal accumulation with adaptive internal resolution to keep thin near-critical structures stable during camera motion.

## Physics represented

Frame dragging and prograde/retrograde asymmetry, deformation of the apparent shadow, higher-order disk images, photon-ring structure, relativistic beaming, gravitational redshift, and Keplerian-like differential orbital velocity. The implementation favors qualitatively correct behavior at interactive frame rates over numerically exact integration.

## Controls

Drag to orbit, scroll to change distance. Camera motion is damped and constrained to keep the subject framed. No on-screen interface is drawn.

## Requirements

A modern desktop browser with hardware-accelerated WebGL 2 (or WebGPU where available) and a discrete GPU. The renderer scales internal resolution to the display and adapts sample counts to maintain frame rate.

## Limitations

Ray step counts are bounded for performance, so extremely deep near-horizon detail is approximated. Disk opacity uses a simplified emission-absorption model without scattering. Integrated GPUs will run at reduced internal resolution.

## License

MIT
