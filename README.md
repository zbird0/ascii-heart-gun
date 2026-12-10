# ascii-heart-gun

A glass water gun that fires heart rings, drawn entirely in ASCII characters in the browser. One HTML file, no libraries.

Every pull of the trigger launches five heart rings in a row. Each ring grows, wobbles and drips as it flies, then fades. The gun kicks back, the liquid in its tank drops and sloshes, and an ECG coil inside the body lights up.

## Run it

Open `index.html` in any modern browser. No build step, no server.

## Controls

- **Click** or **Space**: pull the trigger
- **Drag**: rotate the scene
- If you leave it alone, it fires by itself every couple of seconds.

## How it works

- The gun is a 3D point cloud made of rounded boxes, tubes and a liquid volume. Every point is projected each frame and written into a character grid, with a depth test.
- Glass is faked with Fresnel shading: dark faces, bright rims. The interior (coil, rails, spring, liquid) is drawn over the shell so it shows through.
- Heart rings follow the classic heart curve `x = sin³t`, `y = (13cos t − 5cos 2t − 2cos 3t − cos 4t) / 16`, swept into a tube.
- Bloom is a quarter-size blurred copy of the frame added back on top.
