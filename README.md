![Animated project preview](preview.gif)

[Watch the full MP4](preview.mp4)

# ASCII Heart Gun

A glass water gun that fires heart rings, rendered entirely in ASCII characters in the browser.
Single HTML file, no dependencies, no build step.

**[Live demo](https://zbird0.github.io/ascii-heart-gun/)**

## Features

- Every trigger pull fires a burst of five heart rings that grow, wobble, drip and fade as they fly.
- The gun recoils on each shot; the liquid in its tank drains, sloshes and slowly refills.
- An ECG-shaped coil inside the body lights up with every shot.
- Glass-like rendering: dark faces, bright Fresnel rims and a visible interior.
- Fires on its own when idle, so it works as an ambient loop.

## Controls

| Input | Action |
| --- | --- |
| Click / Space | Pull the trigger |
| Drag | Rotate the scene |

## Running locally

Clone the repository and open `index.html` in any modern browser:

```bash
git clone https://github.com/zbird0/ascii-heart-gun.git
cd ascii-heart-gun
open index.html   # or double-click the file
```

## How it works

1. **Geometry.** The gun is a 3D point cloud built from rounded boxes, tubes and a liquid volume, generated once at startup.
2. **Projection.** Each frame, every point is rotated, projected with perspective and written into a character grid with a per-cell depth test.
3. **Shading.** Brightness comes from Fresnel and specular terms and is mapped onto the character ramp ` .:-=+*#%@`.
4. **Heart rings.** Each ring follows the parametric heart curve
   `x = sin³(t)`, `y = (13cos t − 5cos 2t − 2cos 3t − cos 4t) / 16`,
   swept into a tube and animated along the barrel direction.
5. **Bloom.** A quarter-resolution blurred copy of the frame is composited back with additive blending.

## Author

Made by [@zbird0](https://github.com/zbird0).
